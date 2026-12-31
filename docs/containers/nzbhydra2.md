---
hide:
  - toc
title: hotio/nzbhydra2
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/theotherp/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag32329" onclick="CopyToClipboard('tag32329');return false;" class="tag-decoration">release</div><div id="tag13207" onclick="CopyToClipboard('tag13207');return false;" class="tag-decoration">release-87f96eb</div><div id="tag4217" onclick="CopyToClipboard('tag4217');return false;" class="tag-decoration">release-9.7.0</div><div id="tag21707" onclick="CopyToClipboard('tag21707');return false;" class="tag-decoration">release-v9</div><div id="tag7504" onclick="CopyToClipboard('tag7504');return false;" class="tag-decoration">release-v9.7</div><div id="tag26423" onclick="CopyToClipboard('tag26423');return false;" class="tag-decoration">release-v9.7.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/87f96ebd954af2102dbca8d410ea45ecbdabd729" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/52995175994" target="_blank">2026-12-31 15:58:42</a></td></tr>
<tr><td><div id="tag15142" onclick="CopyToClipboard('tag15142');return false;" class="tag-decoration">testing</div><div id="tag32227" onclick="CopyToClipboard('tag32227');return false;" class="tag-decoration">testing-d7e252c</div><div id="tag3613" onclick="CopyToClipboard('tag3613');return false;" class="tag-decoration">testing-9.7.0</div><div id="tag15583" onclick="CopyToClipboard('tag15583');return false;" class="tag-decoration">testing-v9</div><div id="tag29700" onclick="CopyToClipboard('tag29700');return false;" class="tag-decoration">testing-v9.7</div><div id="tag13627" onclick="CopyToClipboard('tag13627');return false;" class="tag-decoration">testing-v9.7.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/d7e252c6fb207592b01e5d05d7ece375b20a3be1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/52995191904" target="_blank">2026-12-31 15:58:49</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="nzbhydra2" \
        -p 5076:5076 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5076/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/nzbhydra2
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      nzbhydra2:
        container_name: nzbhydra2
        image: ghcr.io/hotio/nzbhydra2
        ports:
          - "5076:5076"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5076/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
