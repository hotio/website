---
hide:
  - toc
title: hotio/tautulli
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/tautulli){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/tautulli){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/tautulli/tautulli){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag11887" onclick="CopyToClipboard('tag11887');return false;" class="tag-decoration">release</div><div id="tag17064" onclick="CopyToClipboard('tag17064');return false;" class="tag-decoration">release-08451b4</div><div id="tag3458" onclick="CopyToClipboard('tag3458');return false;" class="tag-decoration">release-2.19.2</div><div id="tag570" onclick="CopyToClipboard('tag570');return false;" class="tag-decoration">release-v2</div><div id="tag9906" onclick="CopyToClipboard('tag9906');return false;" class="tag-decoration">release-v2.19</div><div id="tag7751" onclick="CopyToClipboard('tag7751');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/08451b41cc8fe56dd0c9b443de41cf6e2d43416d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/48850643397" target="_blank">2026-12-11 18:44:35</a></td></tr>
<tr><td><div id="tag3267" onclick="CopyToClipboard('tag3267');return false;" class="tag-decoration">testing</div><div id="tag7927" onclick="CopyToClipboard('tag7927');return false;" class="tag-decoration">testing-d96c28c</div><div id="tag26266" onclick="CopyToClipboard('tag26266');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag3687" onclick="CopyToClipboard('tag3687');return false;" class="tag-decoration">testing-v2</div><div id="tag25583" onclick="CopyToClipboard('tag25583');return false;" class="tag-decoration">testing-v2.19</div><div id="tag11108" onclick="CopyToClipboard('tag11108');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/d96c28c773eedd2968b0c3a3cde7d871785d836e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/48850665971" target="_blank">2026-12-11 18:44:43</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="tautulli" \
        -p 8181:8181 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8181/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/tautulli
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      tautulli:
        container_name: tautulli
        image: ghcr.io/hotio/tautulli
        ports:
          - "8181:8181"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8181/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
