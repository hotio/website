---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag1064" onclick="CopyToClipboard('tag1064');return false;" class="tag-decoration">nightly</div><div id="tag5266" onclick="CopyToClipboard('tag5266');return false;" class="tag-decoration">nightly-e1a3912</div><div id="tag12967" onclick="CopyToClipboard('tag12967');return false;" class="tag-decoration">nightly-b92493d3dc8fff87c54e936f9be68331520d4052</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/e1a391274521cfc073f482f43baa6840b1505138" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52359207029" target="_blank">2026-12-28 18:33:49</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag11151" onclick="CopyToClipboard('tag11151');return false;" class="tag-decoration">release</div><div id="tag18815" onclick="CopyToClipboard('tag18815');return false;" class="tag-decoration">release-5b75618</div><div id="tag13837" onclick="CopyToClipboard('tag13837');return false;" class="tag-decoration">release-5.2.0</div><div id="tag4088" onclick="CopyToClipboard('tag4088');return false;" class="tag-decoration">release-v5</div><div id="tag15264" onclick="CopyToClipboard('tag15264');return false;" class="tag-decoration">release-v5.2</div><div id="tag23697" onclick="CopyToClipboard('tag23697');return false;" class="tag-decoration">release-v5.2.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/5b756184bdd42870abfe350954b311977d52e027" target="_blank">Modified: meta.json, packages.txt</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/51898027381" target="_blank">2026-12-26 04:40:19</a></td></tr>
<tr><td><div id="tag16094" onclick="CopyToClipboard('tag16094');return false;" class="tag-decoration">testing</div><div id="tag30402" onclick="CopyToClipboard('tag30402');return false;" class="tag-decoration">testing-342fa0b</div><div id="tag1030" onclick="CopyToClipboard('tag1030');return false;" class="tag-decoration">testing-5.2.1RC2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/342fa0b3605db8db31e3951844d88d1b07c68de2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52036240314" target="_blank">2026-12-27 01:10:57</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
